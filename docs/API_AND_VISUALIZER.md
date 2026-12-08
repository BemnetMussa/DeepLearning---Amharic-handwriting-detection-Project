# API & 3D Visualizer Pipeline

## FastAPI Endpoints ([`app.py`](../app.py))

### `POST /predict`
Accepts a multipart image upload (`file`), converts to RGB, resizes to `28×28`, appends an alpha channel for `Predictor.predict_with_heatmap`, and returns the normalized input pixels and layer activations.

**Response Schema (`200 OK`):**
```json
{
  "prediction": "ኽ",
  "confidence": 99.83,
  "input_layer": [0.0, 0.12, "... (784 floats in [0.0, 1.0])"],
  "features": [
    ["... (32 floats — Block 1 channel means)"],
    ["... (64 floats — Block 2 channel means)"],
    ["... (128 floats — Block 3 channel means)"],
    ["... (256 floats — Block 4 channel means)"],
    ["... (237 floats — Classifier logits normalized to [0.0, 1.0])"]
  ]
}
```

### `GET /predict_random`
Samples a random image from `Amharic Dataset/uni_dataset/`, resizes to `28×28`, auto-inverts light-background scans (`mean > 127`) to match white-on-black canvas strokes, and runs the same inference pipeline.

**Response Schema (`200 OK`):**
```json
{
  "prediction": "ካ",
  "true_label": "ካ",
  "confidence": 96.84,
  "input_layer": [0.0, "... (784 floats)"],
  "features": [["32"], ["64"], ["128"], ["256"], ["237"]],
  "filename": "sample.png"
}
```
*(Returns `{"error": "No images found"}` if the dataset directory is empty.)*

---

## Forward Hooks & Feature Reduction

1. **Single-Pass Hook Capture ([`src/inference.py`](../src/inference.py)):**
   `Predictor._load_model` registers forward hooks on `block1`, `block2`, `block3`, `block4`, and `classifier`. Inside `predict_with_heatmap`, `self._capture_features` is enabled only for the initial inference pass and disabled before `GradCAM.generate_cam` runs its backward pass on `block4`—ensuring `predictor.features` always holds **5** tensors instead of 10.
2. **Spatial Channel Averaging ([`app.py`](../app.py)):**
   `_extract_features_summary` reduces each 4D convolutional tensor `(1, C, H, W)` to `(C,)` via `torch.mean(f.squeeze(0), dim=(1, 2))`, squeezes 2D classifier logits `(1, 237) → (237,)`, and divides by `max()` when positive so every layer is scaled to `[0.0, 1.0]`.

---

## Three.js 3D Mapping ([`frontend/src/App.jsx`](../frontend/src/App.jsx))

* **Input Layer (`784`):** `input_layer` updates a `28×28` `THREE.DataTexture` (`updateInputScreen`) mounted at `x = -4`.
* **Hidden Layers (`Block 1`–`Block 4`):** `NETWORK_CONFIG.layers` places 4-cube neuron clusters at `x = 3, 6, 9, 12` (`32`, `64`, `128`, `256` neurons). `renderActiveNetwork` lights up neurons where `|activation| > 0.1` in cyan and illuminates outgoing connection lines.
* **Output Grid (`237` classes):** `buildCharacterGrid` arranges all 237 Amharic Fidel sprites in a `16`-column 3D grid; `summarizePrediction` computes softmax over the 237-d output vector to highlight the winning character and display the Top-3 predictions in the bottom overlay.
