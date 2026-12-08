<div align="center">

# AHCNN — Amharic Handwriting Recognition

**237-class Ethiopic Fidel character recognition powered by PyTorch, FastAPI, and a real-time Three.js 3D neural network visualizer.**

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React 18](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Val Accuracy](https://img.shields.io/badge/Val_Accuracy-89.11%25-10B981?style=for-the-badge)](docs/TRAINING_AND_DATA.md)
[![Classes](https://img.shields.io/badge/Classes-237_Fidel-6366F1?style=for-the-badge)](docs/TRAINING_AND_DATA.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

<br/>

[Architecture](#architecture) • [Engineering Decisions](#key-engineering-decisions) • [Quick Start](#quick-start) • [Model Docs](docs/ARCHITECTURE.md) • [Training & Data](docs/TRAINING_AND_DATA.md) • [API & Visualizer](docs/API_AND_VISUALIZER.md)

<br/>

<img src="assets/demo.jpg" alt="Amharic OCR 3D Neural Network Visualizer" width="100%" />

</div>

---

## Key Metrics

| Metric | Value | Source |
|---|---|---|
| **Classes** | **237** handwritten Amharic Fidel characters | [`Amharic Dataset/uni_dataset/`](Amharic%20Dataset/uni_dataset) |
| **Dataset Size** | **37,652** grayscale `28×28` images (64–321/class, 5× imbalance) | [`docs/TRAINING_AND_DATA.md`](docs/TRAINING_AND_DATA.md) |
| **Validation Accuracy** | **89.11%** (`val_loss: 0.3377`) | [`AHCNN.ipynb`](AHCNN.ipynb) |
| **Train Accuracy** | **91.58%** (`train_loss: 0.2383`) | [`AHCNN.ipynb`](AHCNN.ipynb) |
| **Input Normalization** | `mean = [0.239]`, `std = [0.407]` | [`src/inference.py`](src/inference.py) |

## Visuals & Evaluation

| 3D Layer Activations (Close-Up) | Training Curves & Sample Predictions |
|---|---|
| ![3D Layer Activations Close-Up](assets/activations-closeup.jpg) | ![Training Curves and Sample Predictions](assets/evaluation-results.jpg) |

## Architecture

```mermaid
flowchart LR
    A["28×28 Canvas / Dataset"] --> B["PyTorch AHCNN (4 Conv Blocks + Forward Hooks)"]
    B --> C["FastAPI (/predict, /predict_random)"]
    C --> D["React + Three.js 3D Visualizer"]
```

For layer shapes and parameter details, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Key Engineering Decisions

* **Handling 5× Class Imbalance Across 237 Fidel Characters:** `AHCNN` (`1 → 32 → 64 → 128 → 256` channels) pairs `BatchNorm2d` and `LeakyReLU` with progressive `Dropout` (`0.10 → 0.15 → 0.20 → 0.25`) and `AdaptiveAvgPool2d(1)` before `Linear(256, 237)`—keeping parameter count compact and preventing overfitting on visually similar character variants.
* **Single-Pass Forward Hooks Alongside Grad-CAM:** `Predictor` ([`src/inference.py`](src/inference.py)) captures activations across `block1`–`block4` and `classifier` behind a `_capture_features` guard during the inference pass, so the subsequent `GradCAM.generate_cam` backward pass on `block4` never duplicates hooked tensors.
* **Channel-Averaged Telemetry for 60 FPS WebGL:** `_extract_features_summary` ([`app.py`](app.py)) spatially averages 4D convolutional maps `(1, C, H, W) → (C,)` and normalizes each layer to `[0, 1]` before JSON serialization, keeping Three.js neuron and connection updates smooth in the browser.

## Project Structure

```text
├── app.py                        # FastAPI server (/predict, /predict_random)
├── AHCNN.ipynb                   # Training & evaluation notebook
├── LICENSE                       # MIT License
├── requirements.txt              # Python dependencies
├── docs/
│   ├── ARCHITECTURE.md           # Layer-by-layer AHCNN breakdown
│   ├── TRAINING_AND_DATA.md      # Dataset stats, augmentations & training metrics
│   └── API_AND_VISUALIZER.md     # Endpoint schemas & Three.js activation mapping
├── src/
│   ├── model.py                  # AHCNN PyTorch model (Block1–Block4 + GAP)
│   ├── inference.py              # Predictor + guarded forward hooks
│   └── explainability.py         # Grad-CAM on Block 4
├── frontend/                     # React 18 + Vite + Three.js 3D visualizer
├── assets/
│   ├── amharic_ocr_v2.pth        # Pretrained checkpoint (237 classes)
│   └── frontend/                 # Built single-file Vite bundle
└── Amharic Dataset/              # 237-class 28×28 handwriting dataset
```

## Quick Start

**1. Start the FastAPI backend** (from repo root):
```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

**2. Start the React + Three.js frontend** (in a second terminal):
```bash
cd frontend && npm run dev
```

Open `http://localhost:5173` to draw a character on the canvas (**RUN ANALYSIS**) or toggle **PLAY DATASET** to stream random dataset samples through the 3D network.
