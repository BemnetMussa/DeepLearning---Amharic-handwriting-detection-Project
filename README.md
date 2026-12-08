# AHCNN — Amharic Handwriting Recognition & 3D Activation Visualizer

![Amharic OCR 3D Neural Network Visualizer](assets/demo.png)

A custom PyTorch CNN (`AHCNN`) classifying **237 handwritten Amharic Fidel characters** across **37,652 images** (5× class imbalance, 64–321 samples/class), hitting **89.11% validation / 91.58% train accuracy**, wired into a live **React + Three.js 3D activation visualizer**.

## Key Metrics

| Metric | Value |
|---|---|
| Classes | **237** Amharic Fidel characters |
| Dataset size | **37,652** grayscale images (`28×28`, 64–321 samples/class, 5× imbalance) |
| Validation accuracy | **89.11%** |
| Train accuracy | **91.58%** |
| Input normalization | `mean=0.239`, `std=0.407` |

## System Pipeline

```mermaid
flowchart LR
    A["28×28 Canvas / Dataset"] --> B["PyTorch AHCNN (4 Conv Blocks + Forward Hooks)"]
    B --> C["FastAPI (/predict, /predict_random)"]
    C --> D["React + Three.js 3D Visualizer"]
```

## Model Summary (`AHCNN`)

* **Backbone:** 4 convolutional blocks (`3×3` conv, stride 1, padding 1) with channels `1 → 32 → 64 → 128 → 256`
* **Normalization & Activation:** `BatchNorm2d` + `LeakyReLU` per block; `MaxPool2d(2)` on Blocks 1–3 (omitted in Block 4)
* **Regularization:** Progressive `Dropout` (`0.10 → 0.15 → 0.20 → 0.25`)
* **Head:** `AdaptiveAvgPool2d(1)` (GAP) → `Linear(256, 237)`
* **Explainability & Telemetry:** `Grad-CAM` targeting `Block 4` ([src/explainability.py](src/explainability.py)) and PyTorch forward hooks capturing layer activations for the 3D scene ([src/inference.py](src/inference.py))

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
└── assets/
    └── amharic_ocr_v2.pth  # Pretrained checkpoint (237 classes)
```
