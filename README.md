<div align="center">

# AHCNN — Amharic Handwriting Recognition

**237-class Ethiopic Fidel character recognition powered by PyTorch, FastAPI, and a real-time Three.js 3D neural network visualizer.**

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)

<br/>

![Amharic OCR 3D Neural Network Visualizer](assets/demo.png)

</div>

---

## Key Metrics

| Metric | Value |
|---|---|
| **Classes** | **237** handwritten Amharic Fidel characters |
| **Dataset** | **37,652** grayscale images (`28×28`, 64–321 samples/class, 5× imbalance) |
| **Validation Accuracy** | **89.11%** |
| **Train Accuracy** | **91.58%** |
| **Input Normalization** | `mean = 0.239`, `std = 0.407` |

## Architecture Pipeline

```mermaid
flowchart LR
    A["28×28 Canvas / Dataset"] --> B["PyTorch AHCNN (4 Conv Blocks + Forward Hooks)"]
    B --> C["FastAPI (/predict, /predict_random)"]
    C --> D["React + Three.js 3D Visualizer"]
```

## Key Engineering Decisions

* **Handling 5× Class Imbalance Across 237 Fidel Characters:** `AHCNN` (`1 → 32 → 64 → 128 → 256` channels) pairs `BatchNorm2d` and `LeakyReLU` with progressive `Dropout` (`0.10 → 0.15 → 0.20 → 0.25`) and `AdaptiveAvgPool2d(1)` before `Linear(256, 237)`—keeping parameter count compact and preventing overfitting on visually similar character variants.
* **Zero-Duplication Forward Hooks with Grad-CAM:** `Predictor` (`src/inference.py`) captures intermediate activations across `block1`–`block4` and `classifier` via a `_capture_features` guard during the inference pass, so the subsequent `GradCAM.generate_cam` pass on `block4` never duplicates hooked tensors.
* **Browser-Smooth 3D Activation Streaming:** `app.py` (`_extract_features_summary`) spatially averages 4D convolutional feature maps `(B, C, H, W) → (C,)` and normalizes each layer to `[0, 1]` before JSON serialization, allowing Three.js to animate all 5 network layers and the 237-class output grid at 60 FPS.

## Quick Start

**1. Start the FastAPI backend** (from repo root):
```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

**2. Start the React + Three.js frontend** (in a second terminal):
```bash
cd frontend && npm run dev
```

Open `http://localhost:5173` to draw a character in the canvas (**RUN ANALYSIS**) or toggle **PLAY DATASET** to stream random dataset samples through the 3D network.

## Project Structure

```text
├── app.py                  # FastAPI server (/predict, /predict_random)
├── AHCNN.ipynb             # Training & evaluation notebook
├── requirements.txt        # Python dependencies
├── MODEL_ARCHITECTURE.md   # Layer-by-layer model breakdown
├── src/
│   ├── model.py            # AHCNN PyTorch architecture
│   ├── inference.py        # Predictor + forward hooks
│   └── explainability.py   # Grad-CAM implementation
├── frontend/               # React 18 + Vite + Three.js 3D visualizer
├── assets/
│   ├── amharic_ocr_v2.pth  # Pretrained checkpoint (237 classes)
│   └── frontend/           # Built single-file bundle
└── Amharic Dataset/        # 237-class 28×28 handwriting dataset
```
