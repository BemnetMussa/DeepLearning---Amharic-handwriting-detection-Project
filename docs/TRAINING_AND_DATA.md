# Training & Dataset (`AHCNN.ipynb`)

All dataset statistics, transforms, hyperparameters, and metrics below are taken directly from [`AHCNN.ipynb`](../AHCNN.ipynb).

## Dataset

* **Directory layout:** `Amharic Dataset/uni_dataset/<character>/` — one folder per Ethiopic Fidel class.
* **Classes:** **237** character classes.
* **Total images:** **37,652** grayscale images resized to `28×28`.
* **Class distribution:** 64 (min) to 321 (max) samples per class (~5× imbalance ratio).
* **Train / Validation split:** 80% / 20% via `torch.utils.data.random_split` (30,121 train / 7,531 validation; 471 train / 118 validation batches at `batch_size=64`).

## Preprocessing & Augmentations

* **Dataset normalization:** `mean = [0.239]`, `std = [0.407]` (shared with [`src/inference.py`](../src/inference.py)).
* **Training transforms (`train_transform`):**
  * `Grayscale(num_output_channels=1)` → `Resize((28, 28))`
  * `RandomAffine(degrees=7, translate=(0.05, 0.05), scale=(0.95, 1.05))`
  * `ColorJitter(brightness=0.1, contrast=0.1)`
  * `ToTensor()` → Gaussian noise (`x + 0.02 * torch.randn_like(x)`) → `Normalize(mean=[0.239], std=[0.407])`
* **Validation transforms (`val_transform`):**
  * `Grayscale(num_output_channels=1)` → `Resize((28, 28))` → `ToTensor()` → `Normalize(mean=[0.239], std=[0.407])`

## Training Configuration & Results

| Setting | Value |
|---|---|
| Batch size | `64` |
| Loss function | `torch.nn.CrossEntropyLoss()` |
| Optimizer | `torch.optim.Adam(lr=0.001)` |
| Scheduler | `ReduceLROnPlateau(mode='min', factor=0.5, patience=3, min_lr=1e-6)` |
| Checkpoint | `assets/amharic_ocr_v2.pth` (`model_state_dict` + `class_to_idx` for 237 classes) |

**Logged Metrics (`AHCNN.ipynb`, Cell 12):**
* **Train Loss / Accuracy:** `0.2383` / **91.58%**
* **Validation Loss / Accuracy:** `0.3377` / **89.11%**
